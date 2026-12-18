<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/egw6owh4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="egw6owh4q"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:delete-dustbin-01-solid" /></template>
