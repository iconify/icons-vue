<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/q/ql0si8bnn.css';
import '../../css/t/ts-zzcb0d.css';
import '../../css/r/rt9v9sb0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ql0si8bnn wm-k"/><path class="ts-zzcb0d wm-shine"/><path class="rt9v9sb0t wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:folder-key" /></template>
