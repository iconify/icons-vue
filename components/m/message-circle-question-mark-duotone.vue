<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/m/mgq4vebil.css';
import '../../css/o/owcrvxbsm.css';
import '../../css/o/oix72ibkt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mgq4vebil"/><path class="owcrvxbsm"/><path class="oix72ibkt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:message-circle-question-mark-duotone" /></template>
