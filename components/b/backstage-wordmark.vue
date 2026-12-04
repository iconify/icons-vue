<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nv17brgwq.css';
import '../../css/o/o2fjm0buf.css';
import '../../css/t/tgv8p_4dr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="nv17brgwq"/><path class="o2fjm0buf"/><path class="tgv8p_4dr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:backstage-wordmark" /></template>
