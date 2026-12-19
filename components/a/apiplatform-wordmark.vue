<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/wp9evsl0e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="wp9evsl0e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:apiplatform-wordmark" /></template>
