<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/t1djo7nht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="t1djo7nht"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:check" /></template>
