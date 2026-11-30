<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/k/k9uuk5biv.css';
import '../../css/r/rwja3hbip.css';
import '../../css/b/bp6onpbqj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":16,"height":16};
const content = `<g class="ft5dv1b6b"><path class="k9uuk5biv"/><path class="rwja3hbip"/><path class="bp6onpbqj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-duotone:file-diff" /></template>
