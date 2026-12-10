<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/g3euk-b8g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="g3euk-b8g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-grillplats" /></template>
