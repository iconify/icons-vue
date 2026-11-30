<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l9n05hbpw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="l9n05hbpw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:task-logo-filled" /></template>
