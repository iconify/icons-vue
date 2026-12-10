<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tsc_71r4j.css';
import '../../css/e/ec7qfm37g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":640,"height":480};
const content = `<path class="tsc_71r4j"/><path class="ec7qfm37g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="flag:nato-4x3" /></template>
