<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cnd_lbcwi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cnd_lbcwi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:circle-chevron-up-right-down-left" /></template>
