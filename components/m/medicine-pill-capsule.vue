<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jbdzhxblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jbdzhxblv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:medicine-pill-capsule" /></template>
