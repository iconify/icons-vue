<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jo1w481cp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jo1w481cp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-airflow-logo" /></template>
