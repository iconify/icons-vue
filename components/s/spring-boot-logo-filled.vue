<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hd82umuys.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hd82umuys"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spring-boot-logo-filled" /></template>
