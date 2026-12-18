<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w7c112b8z.css';
import '../../css/a/a3m6_obqw.css';
import '../../css/t/twt0pqo2t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="w7c112b8z"/><path class="a3m6_obqw"/><line x1="15" x2="20.5" y1="12" y2="12"/><path class="twt0pqo2t"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:trigger" /></template>
