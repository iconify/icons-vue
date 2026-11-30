<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ien5i_ber.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ien5i_ber"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:sailsjs-logo-filled" /></template>
