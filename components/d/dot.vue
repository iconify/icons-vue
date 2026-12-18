<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o17as3buo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<circle class="o17as3buo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:dot" /></template>
