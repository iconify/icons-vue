<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/ozhyq6_4u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ozhyq6_4u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:folder-key-solid" /></template>
