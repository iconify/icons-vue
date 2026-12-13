<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kfk-84btb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kfk-84btb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:supabase-solid" /></template>
