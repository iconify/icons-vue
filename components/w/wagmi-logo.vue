<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fqpm0etgy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fqpm0etgy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wagmi-logo" /></template>
