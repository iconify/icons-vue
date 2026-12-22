<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d0ln7fbvn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="d0ln7fbvn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:knative-wordmark" /></template>
