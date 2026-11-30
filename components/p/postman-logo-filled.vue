<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mg6c3qb5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mg6c3qb5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:postman-logo-filled" /></template>
