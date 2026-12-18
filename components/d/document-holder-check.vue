<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/ch28jmb4w.css';
import '../../css/s/sul8xtbfm.css';
import '../../css/x/xehz6w1oa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ch28jmb4w"/><path class="sul8xtbfm"/><path class="xehz6w1oa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:document-holder-check" /></template>
