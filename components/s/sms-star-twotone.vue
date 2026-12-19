<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ayz_px69o.css';
import '../../css/e/et7bcebbf.css';
import '../../css/s/sv6hbzbzi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ayz_px69o"/><path class="et7bcebbf"/><path class="sv6hbzbzi"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:sms-star-twotone" /></template>
