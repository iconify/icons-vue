<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gbobgx0mk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gbobgx0mk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:okta-logo-filled" /></template>
