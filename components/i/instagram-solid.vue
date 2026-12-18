<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ime0s6ukw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ime0s6ukw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:instagram-solid" /></template>
