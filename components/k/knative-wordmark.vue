<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j-sb31qjg.css';
import '../../css/b/b7_k61ybl.css';
import '../../css/r/rlb734c6s.css';
import '../../css/l/ltghwokjd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="j-sb31qjg"/><path class="b7_k61ybl"/><path class="rlb734c6s"/><path class="ltghwokjd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:knative-wordmark" /></template>
