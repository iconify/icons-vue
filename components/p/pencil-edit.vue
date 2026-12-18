<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hi9h_tmgw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hi9h_tmgw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:pencil-edit" /></template>
