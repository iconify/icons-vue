<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ovhv34icn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ovhv34icn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:laptop-solid" /></template>
