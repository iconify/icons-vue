<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w9h7unfoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w9h7unfoh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:craft-cms-logo-filled" /></template>
