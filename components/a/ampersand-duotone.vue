<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pdrcwia4n.css';
import '../../css/b/bryyy1dlj.css';
import '../../css/w/wrfjs43gu.css';
import '../../css/v/vchotnr3m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pdrcwia4n"/><path class="bryyy1dlj"/><path class="wrfjs43gu"/><path class="vchotnr3m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ampersand-duotone" /></template>
