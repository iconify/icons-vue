<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fng6irbns.css';
import '../../css/n/ns598pijq.css';
import '../../css/q/q31gi4bbj.css';
import '../../css/o/oc455qnfz.css';
import '../../css/f/ft5dv1b6b.css';
import '../../css/a/aede1vp7h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<mask id="SVGNLMN6c5o" width="24" height="24" x="0" y="0" maskUnits="userSpaceOnUse"><rect class="fng6irbns"/><path class="ns598pijq"/><path class="q31gi4bbj"/><path class="oc455qnfz"/></mask><g mask="url(#SVGNLMN6c5o)" class="ft5dv1b6b"><path class="aede1vp7h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:dice-bold" /></template>
