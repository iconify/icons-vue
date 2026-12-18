<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/u/ue0l0qb1u.css';
import '../../css/k/k63zyuu6c.css';
import '../../css/e/e41tetbia.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ue0l0qb1u"/><path class="k63zyuu6c"/><path class="e41tetbia"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:circle-gauge" /></template>
