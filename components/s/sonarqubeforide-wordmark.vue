<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rmddqvbyy.css';
import '../../css/q/qtc95p2bs.css';
import '../../css/q/qmkby-z3f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="rmddqvbyy"/><path class="qtc95p2bs"/><path class="qmkby-z3f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:sonarqubeforide-wordmark" /></template>
