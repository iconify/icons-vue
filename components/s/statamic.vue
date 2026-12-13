<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x9fq2rb_a.css';
import '../../css/f/fk9pm9y9u.css';
import '../../css/z/zkxp1j4hp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="x9fq2rb_a"/><path class="fk9pm9y9u"/><path class="zkxp1j4hp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:statamic" /></template>
