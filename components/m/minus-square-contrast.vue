<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gew-8acxd.css';
import '../../css/n/nnnkcxulh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gew-8acxd"/><path class="nnnkcxulh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-square-contrast" /></template>
