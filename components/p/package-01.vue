<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/q4zj_jbec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="q4zj_jbec"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:package-01" /></template>
