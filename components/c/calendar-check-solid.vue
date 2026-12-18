<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zzv5kccjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zzv5kccjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:calendar-check-solid" /></template>
