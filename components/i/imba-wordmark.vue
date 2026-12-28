<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pe8yp1_-l.css';
import '../../css/u/u9a45yb1d.css';
import '../../css/a/ayld08psy.css';
import '../../css/w/wqbe3ebnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="pe8yp1_-l"/><path class="u9a45yb1d"/><path class="ayld08psy"/><path class="wqbe3ebnz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:imba-wordmark" /></template>
