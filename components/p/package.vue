<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/kweeekono.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="kweeekono"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="siunta:package" /></template>
