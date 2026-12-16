<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sx9ud3z6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="primary sx9ud3z6b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:kali-linux" /></template>
