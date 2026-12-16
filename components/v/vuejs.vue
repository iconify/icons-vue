<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hkp7irbzg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hkp7irbzg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:vuejs" /></template>
