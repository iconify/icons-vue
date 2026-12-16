<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/r0utfzj8c.css';
import '../../css/r/rkg4wzbwx.css';
import '../../css/m/m4hs_n3yj.css';
import '../../css/p/pozl01zku.css';
import '../../css/n/n2wyo1bkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":128,"height":128};
const content = `<path class="r0utfzj8c"/><path class="rkg4wzbwx"/><path class="m4hs_n3yj"/><path class="pozl01zku"/><path class="n2wyo1bkm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="devicon:openshift" /></template>
