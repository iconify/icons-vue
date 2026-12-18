<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c3aio3bka.css';
import '../../css/d/d7xvtxegn.css';
import '../../css/g/griuh6b0h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c3aio3bka"/><line x1="6" x2="16.5" y1="16" y2="3"/><line x1="16.5" x2="16.5" y1="3" y2="11.5"/><circle class="d7xvtxegn"/><path class="griuh6b0h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wrecking-ball" /></template>
