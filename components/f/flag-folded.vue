<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lp-wlzb7y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lp-wlzb7y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:flag-folded" /></template>
