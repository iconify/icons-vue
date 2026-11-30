<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gccowk57n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gccowk57n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:laptop-off-solid" /></template>
