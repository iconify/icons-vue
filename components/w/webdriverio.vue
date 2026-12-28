<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ekwp50hpp.css';
import '../../css/q/quy2pqb3y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ekwp50hpp"/><path class="quy2pqb3y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:webdriverio" /></template>
