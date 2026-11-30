<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/di4zh8p8i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="di4zh8p8i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:nixos-logo" /></template>
