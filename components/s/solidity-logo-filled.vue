<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lgqji7f9x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lgqji7f9x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:solidity-logo-filled" /></template>
