<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n4o6khbwr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n4o6khbwr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:django-logo-filled" /></template>
