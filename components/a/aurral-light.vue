<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xl98y4_qo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<path class="xl98y4_qo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:aurral-light" /></template>
