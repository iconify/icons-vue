<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o_fbt8ytn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o_fbt8ytn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:spring-boot-logo" /></template>
