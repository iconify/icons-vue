<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-b26uo0t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v-b26uo0t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:npm-solid" /></template>
