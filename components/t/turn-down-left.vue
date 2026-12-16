<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uq9rueb5h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uq9rueb5h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="meteor-icons:turn-down-left" /></template>
