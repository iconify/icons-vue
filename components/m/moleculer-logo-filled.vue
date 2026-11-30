<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dfwhlm11u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dfwhlm11u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:moleculer-logo-filled" /></template>
