<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/w/w_1qsoq-t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="w_1qsoq-t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flyway-logo" /></template>
