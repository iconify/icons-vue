<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jw1a2r8nn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="jw1a2r8nn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:sonarqubeserver-wordmark" /></template>
