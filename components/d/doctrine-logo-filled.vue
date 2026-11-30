<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pj462h3ih.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pj462h3ih"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:doctrine-logo-filled" /></template>
