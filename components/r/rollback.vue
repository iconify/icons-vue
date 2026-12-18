<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rt9zhn4tv.css';
import '../../css/s/s944_acva.css';
import '../../css/t/tpy2627cr.css';
import '../../css/l/ljuspeuni.css';
import '../../css/u/uecnnvbgb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="rt9zhn4tv"/><circle class="s944_acva"/><circle class="tpy2627cr"/><line x1="7.25" x2="9.75" y1="16" y2="16"/><line x1="14.25" x2="16.75" y1="16" y2="16"/><path class="ljuspeuni"/><path class="uecnnvbgb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:rollback" /></template>
