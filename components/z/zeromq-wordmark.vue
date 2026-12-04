<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eh8tuubjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="eh8tuubjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:zeromq-wordmark" /></template>
