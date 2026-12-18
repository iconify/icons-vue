<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/c6azr1hrp.css';
import '../../css/a/a-q245b5i.css';
import '../../css/o/orpepqb6l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="c6azr1hrp"/><path class="a-q245b5i"/><path class="orpepqb6l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:flask" /></template>
