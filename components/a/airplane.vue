<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/euf6vcbjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="euf6vcbjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:airplane" /></template>
