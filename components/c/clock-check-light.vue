<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fr6xbbblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fr6xbbblv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-check-light" /></template>
