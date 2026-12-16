<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mme3zerql.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mme3zerql"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:anthropic" /></template>
