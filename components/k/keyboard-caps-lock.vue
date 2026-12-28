<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jdapn3bjo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jdapn3bjo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:keyboard-caps-lock" /></template>
