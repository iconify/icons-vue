<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ubg4sd-lw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ubg4sd-lw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:graphite-logo" /></template>
