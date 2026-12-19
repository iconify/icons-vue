<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lhz_1rjhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lhz_1rjhn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-user-check" /></template>
