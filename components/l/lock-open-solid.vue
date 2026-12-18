<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8b-utblg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="p8b-utblg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:lock-open-solid" /></template>
