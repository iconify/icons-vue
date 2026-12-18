<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/trlguilzx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="trlguilzx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:floppy-solid" /></template>
