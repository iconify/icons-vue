<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/glr94rbjk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="glr94rbjk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:october-cms-logo-filled" /></template>
