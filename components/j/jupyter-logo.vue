<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iit4wccxe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iit4wccxe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jupyter-logo" /></template>
