<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p83wtlbpk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p83wtlbpk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:timber" /></template>
