<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d-vxpj0df.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d-vxpj0df"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="matita:message-circle" /></template>
