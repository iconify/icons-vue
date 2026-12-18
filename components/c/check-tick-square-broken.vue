<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p125ox2hz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p125ox2hz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:check-tick-square-broken" /></template>
