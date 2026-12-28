<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ouh3qdb4k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="ouh3qdb4k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:apachesolr-wordmark" /></template>
