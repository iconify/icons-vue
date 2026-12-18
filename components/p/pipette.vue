<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fd7yiyb4f.css';
import '../../css/h/hf_fx_50w.css';
import '../../css/g/grnflcvyb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fd7yiyb4f"/><path class="hf_fx_50w"/><path class="grnflcvyb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:pipette" /></template>
