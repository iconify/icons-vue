<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dilqj7bht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dilqj7bht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:phone-user" /></template>
