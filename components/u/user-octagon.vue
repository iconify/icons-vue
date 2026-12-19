<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sf4t1nbks.css';
import '../../css/f/fm9ptbbxi.css';
import '../../css/x/xyxwm6bdx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="sf4t1nbks"/><path class="fm9ptbbxi"/><path class="xyxwm6bdx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:user-octagon" /></template>
