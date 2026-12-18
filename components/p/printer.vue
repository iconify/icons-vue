<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aj7pmsbei.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aj7pmsbei"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:printer" /></template>
