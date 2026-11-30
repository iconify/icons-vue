<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ezqvk3veo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ezqvk3veo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:openbao-logo-filled" /></template>
