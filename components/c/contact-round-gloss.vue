<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pf_m4mloo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pf_m4mloo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:contact-round-gloss" /></template>
