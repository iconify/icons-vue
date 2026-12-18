<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vdv6q2bda.css';
import '../../css/u/ui_tkl59u.css';
import '../../css/i/i_ott48zm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="vdv6q2bda"/><circle class="ui_tkl59u"/><path class="i_ott48zm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:avatar-stack" /></template>
