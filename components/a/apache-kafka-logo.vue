<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/m-quckb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="m-quckb9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:apache-kafka-logo" /></template>
