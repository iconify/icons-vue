<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xd_cw2bgm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xd_cw2bgm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:moon-waning-quarter" /></template>
