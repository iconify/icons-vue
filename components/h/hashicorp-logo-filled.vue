<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mmw1rxbta.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mmw1rxbta"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hashicorp-logo-filled" /></template>
