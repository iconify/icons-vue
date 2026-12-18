<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/du7dq6bsu.css';
import '../../css/o/obtqoibts.css';
import '../../css/w/wrl_n_bew.css';
import '../../css/e/e0u3qtbzv.css';
import '../../css/n/nrqtibcbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="du7dq6bsu"/><path class="obtqoibts"/><path class="wrl_n_bew"/><path class="e0u3qtbzv"/><path class="nrqtibcbo"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:hierarchy" /></template>
