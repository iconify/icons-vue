<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qouod8sci.css';
import '../../css/d/dzqnntd5n.css';
import '../../css/m/mrdp7zg3t.css';
import '../../css/w/w5deh43hm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="qouod8sci"/><path class="dzqnntd5n"/><path class="mrdp7zg3t"/><path class="w5deh43hm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:sonarqubecloud-wordmark" /></template>
