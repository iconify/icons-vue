<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tm3sdyspc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="tm3sdyspc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hyperskill-logo-filled" /></template>
