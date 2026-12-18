<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/evd_udn_h.css';
import '../../css/b/bjjj0lbmb.css';
import '../../css/n/nhzvwga3e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="evd_udn_h"/><path class="bjjj0lbmb"/><path class="nhzvwga3e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:timer" /></template>
