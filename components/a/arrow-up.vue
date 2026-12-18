<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hfvvv2bvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hfvvv2bvk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:arrow-up" /></template>
