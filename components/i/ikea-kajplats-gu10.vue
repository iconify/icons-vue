<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n58cfcckn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n58cfcckn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="cbi:ikea-kajplats-gu10" /></template>
