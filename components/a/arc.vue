<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hti1v2ban.css';
import '../../css/f/fxwnb7vgp.css';
import '../../css/b/bopi9b9jn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hti1v2ban"/><circle class="fxwnb7vgp"/><circle class="bopi9b9jn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arc" /></template>
