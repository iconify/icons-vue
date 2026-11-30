<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v47igub6t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v47igub6t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:greptimedb-logo" /></template>
