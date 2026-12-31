<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qfmqwls8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="qfmqwls8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:cockroachdb-wordmark" /></template>
