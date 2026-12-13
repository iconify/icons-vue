<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s2nmoi5cw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="s2nmoi5cw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon-plain:sonarqubecommunitybuild-wordmark" /></template>
