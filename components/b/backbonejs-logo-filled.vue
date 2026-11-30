<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bre_0fq7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bre_0fq7u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:backbonejs-logo-filled" /></template>
