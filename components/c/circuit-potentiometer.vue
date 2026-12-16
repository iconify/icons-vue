<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ufxt_-bba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ufxt_-bba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:circuit-potentiometer" /></template>
