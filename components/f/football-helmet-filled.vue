<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bz19bkt4n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="bz19bkt4n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:football-helmet-filled" /></template>
