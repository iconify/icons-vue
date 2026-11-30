<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ftkgx38fe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ftkgx38fe"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:selenium-logo-filled" /></template>
