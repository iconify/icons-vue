<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y-fk2fbub.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y-fk2fbub"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jhipster-logo-filled" /></template>
