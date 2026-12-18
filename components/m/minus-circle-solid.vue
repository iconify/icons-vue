<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/h7frtgbmg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="h7frtgbmg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:minus-circle-solid" /></template>
