<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/ntpd7fc4k.css';
import '../../css/q/qtwgzldcr.css';
import '../../css/s/sk4qikmgr.css';
import '../../css/z/z-l10bb-g.css';
import '../../css/d/d0pghrbaw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="ntpd7fc4k"/><circle class="qtwgzldcr"/><circle class="sk4qikmgr"/><circle class="z-l10bb-g"/><path class="d0pghrbaw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:moon-phases" /></template>
