<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u75zo6bnu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u75zo6bnu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:gender-male" /></template>
