<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/no7qg86eo.css';
import '../../css/u/u64n7bp2q.css';
import '../../css/r/r0vg44tts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="no7qg86eo"/><path class="u64n7bp2q"/><path class="r0vg44tts"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:rows-2-plus-bottom-duotone" /></template>
